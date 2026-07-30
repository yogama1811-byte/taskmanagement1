# TaskBoard — Task Management System

A full-stack task management application with user authentication, task CRUD,
status tracking, and search/filtering. Built as a technical assignment
demonstrating frontend, backend, REST API, database, and auth practices.

## Project Overview

Users can register, log in, and manage their own tasks — creating, viewing,
updating, and deleting tasks, changing task status, and searching/filtering
their task list by title, status, and priority. All task data is scoped per
user via JWT-authenticated APIs.

## Technologies Used

**Frontend**
- React 18 + TypeScript
- Vite
- React Router v6
- Tailwind CSS
- Axios

**Backend**
- Node.js + Express.js
- MySQL (via `mysql2`)
- JWT (`jsonwebtoken`) for authentication
- `bcryptjs` for password hashing
- `express-validator` for input validation

**Tooling**
- Git & GitHub for version control

## Project Structure

```
task-management-system/
├── backend/
│   ├── src/
│   │   ├── config/        # DB connection & app config
│   │   ├── controllers/   # Request handlers
│   │   ├── middleware/    # Auth, validation, error handling
│   │   ├── models/        # SQL query layer
│   │   ├── routes/        # Express routers
│   │   ├── services/      # Business logic
│   │   ├── app.js
│   │   └── server.js
│   ├── database/
│   │   └── schema.sql     # Table definitions
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── api/           # Axios instance + API calls
│   │   ├── components/    # Reusable UI components
│   │   ├── context/       # Auth context (JWT session)
│   │   ├── pages/         # Route-level pages
│   │   └── types/         # Shared TypeScript types
│   └── .env.example
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js v18+
- MySQL v8+
- npm

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd task-management-system
```

### 2. Database Setup
Log into MySQL and run the schema file:
```bash
mysql -u root -p < backend/database/schema.sql
```
This creates the `task_management_db` database along with the `users` and
`tasks` tables.

### 3. Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your MySQL credentials and a JWT secret
npm run dev
```
The API runs on `http://localhost:5000` by default. Visit
`http://localhost:5000/api/health` to confirm it's running.

### 4. Frontend Setup
```bash
cd frontend
npm install
cp .env.example .env
# Edit .env if your backend runs on a different URL
npm run dev
```
The app runs on `http://localhost:5173` by default.

## Environment Variables

**Backend (`backend/.env`)**

| Variable | Description |
|---|---|
| `PORT` | Port the API server listens on (default `5000`) |
| `NODE_ENV` | `development` or `production` |
| `DB_HOST` | MySQL host |
| `DB_PORT` | MySQL port (default `3306`) |
| `DB_USER` | MySQL username |
| `DB_PASSWORD` | MySQL password |
| `DB_NAME` | Database name (default `task_management_db`) |
| `JWT_SECRET` | Secret used to sign JWTs — use a long random string |
| `JWT_EXPIRES_IN` | Token expiry, e.g. `1d` |
| `CLIENT_URL` | Frontend origin, used for CORS |

**Frontend (`frontend/.env`)**

| Variable | Description |
|---|---|
| `VITE_API_BASE_URL` | Base URL of the backend API, e.g. `http://localhost:5000/api` |

> Never commit real `.env` files — only `.env.example` is tracked in Git.

## API Endpoint Documentation

Base URL: `http://localhost:5000/api`

All task endpoints require an `Authorization: Bearer <token>` header.

### Auth

| Method | Endpoint | Description | Body |
|---|---|---|---|
| POST | `/auth/register` | Register a new user | `{ name, email, password }` |
| POST | `/auth/login` | Log in and receive a JWT | `{ email, password }` |
| POST | `/auth/logout` | Log out (client discards token) | — (auth required) |
| GET | `/auth/me` | Get the logged-in user's profile | — (auth required) |

**Register/Login response**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": { "id": 1, "name": "Yoga", "email": "yoga@example.com" },
    "token": "eyJhbGciOi..."
  }
}
```

### Tasks
All routes below require the `Authorization` header.

| Method | Endpoint | Description | Query/Body |
|---|---|---|---|
| GET | `/tasks` | List tasks (search, filter, paginate) | Query: `search, status, priority, page, limit` |
| GET | `/tasks/:id` | Get a single task | — |
| POST | `/tasks` | Create a task | `{ title, description, status, priority, dueDate }` |
| PUT | `/tasks/:id` | Update a task | Any of the fields above |
| PATCH | `/tasks/:id/status` | Update only the status | `{ status }` |
| DELETE | `/tasks/:id` | Delete a task | — |
| GET | `/tasks/stats/summary` | Get task counts by status (for the dashboard overview) | — |

**Example: GET `/tasks?search=demo&status=Pending&priority=High&page=1&limit=10`**
```json
{
  "success": true,
  "data": {
    "tasks": [ /* array of task objects */ ],
    "total": 4,
    "page": 1,
    "limit": 10,
    "totalPages": 1
  }
}
```

**Task object shape**
```json
{
  "id": 1,
  "user_id": 1,
  "title": "Prepare client demo",
  "description": "Walk through the new dashboard",
  "status": "Pending",
  "priority": "High",
  "due_date": "2026-08-01",
  "created_at": "2026-07-20T10:00:00.000Z",
  "updated_at": "2026-07-20T10:00:00.000Z"
}
```

Valid `status` values: `Pending`, `In Progress`, `Completed`
Valid `priority` values: `Low`, `Medium`, `High`

## Security Notes
- Passwords are hashed with bcrypt (10 salt rounds) before storage.
- JWTs are issued on login/register and stored in an **httpOnly, SameSite
  cookie** — not in `localStorage` — so the token is never reachable by
  JavaScript and is not exposed to XSS-based theft. `secure: true` is enabled
  automatically in production (HTTPS only).
- `withCredentials: true` on the frontend axios instance ensures the cookie
  is sent with every request; CORS is configured with `credentials: true` and
  a fixed origin (not `*`) so the cookie can only be used from the trusted client.
- Only non-sensitive user data (`id`, `name`, `email`) is cached in
  `localStorage` for UI purposes — never the token itself.
- All task queries are scoped to `req.user.id` from the verified JWT, so users
  can only ever read/write their own tasks.
- Input is validated on the backend via `express-validator` in addition to
  frontend form validation, and validation errors are returned as a
  structured `{ field, message }[]` array so the frontend can show
  field-specific messages instead of a generic error.
- New tasks cannot be created with a due date in the past (validated on both
  the frontend date picker and the backend).

## Recent Improvements (Production Pass)
- Switched auth from a `localStorage` JWT to an httpOnly cookie.
- Added toast notifications (`react-hot-toast`) for all create/update/delete/
  auth actions, replacing silent failures and default browser alerts.
- Replaced `window.confirm()` with a custom `ConfirmModal` component for task deletion.
- Added field-specific validation error display on the task form, sourced
  directly from the backend's structured validation errors.
- Added a due-date restriction preventing new tasks from being created already overdue.
- Added a Task Overview section on the dashboard (`GET /tasks/stats/summary`)
  showing Total / Pending / In Progress / Completed counts.
- Added an "Overdue" badge on any task whose due date has passed and isn't marked Completed.

## Notes on Implementation Choices
- Raw SQL (via `mysql2`) is used instead of an ORM to keep the database layer
  transparent and easy to review against `schema.sql`.
- The backend follows a Routes → Controllers → Services → Models layering so
  business logic (services) stays separate from HTTP concerns (controllers).
- JWT auth is stateless; logout is handled by discarding the token client-side.

## Possible Future Enhancements
- Deploy frontend (Vercel/Netlify) and backend (Render/Railway) with a managed MySQL instance
- Add pagination controls beyond the current page/limit query params
- Role-based access control (e.g. admin vs regular user)
- Mobile-friendly PWA wrapper
