# Hostel Room Allocation Portal — MERN

A role-based hostel application and room allocation system built with React, Express, Node.js and MongoDB.

## Requirements
- Node.js 18+
- MongoDB Community Server or MongoDB Atlas
- npm

## Setup (Windows PowerShell)

### 1. Configure backend
```powershell
cd server
npm install
Copy-Item .env.example .env
```
Edit `server/.env`: set `MONGO_URI` and replace `JWT_SECRET` and the initial admin password.

### 2. Seed initial admin, hostel and rooms
```powershell
npm run seed
```
Default demo admin (change before use):
- Email: `warden@example.com`
- Password: `ChangeMe123!`

### 3. Start backend
```powershell
npm run dev
```
API runs at http://localhost:5000

### 4. Start frontend (new terminal)
```powershell
cd client
npm install
npm run dev
```
Open http://localhost:5173

## Student flow
1. Register from the login page.
2. Sign in using roll number and password.
3. Submit one application per academic year.
4. Track status and room allocation from the student dashboard.

## Warden flow
1. Sign in using seeded admin email and password.
2. Review and approve/reject applications.
3. Add hostels and rooms.
4. Allocate a room to an approved application.
5. View allocated students and vacate rooms when needed.

## Environment variables
See `server/.env.example`. Optional frontend API URL: create `client/.env` with `VITE_API_URL=http://localhost:5000/api`.

## API overview
- `/api/auth/*` registration, login, current user, logout
- `/api/applications` submit application
- `/api/applications/mine` current student's application/allocation
- `/api/admin/dashboard` statistics
- `/api/admin/applications` application review
- `/api/admin/hostels` hostel management
- `/api/admin/rooms` room inventory
- `/api/admin/allocations` allocation and vacancy management

## Notes
- The API uses JWT bearer tokens. Logout removes the client token; JWTs remain valid until expiry unless a token denylist/session store is added.
- Room occupancy uses a guarded atomic increment and rolls back if allocation creation fails. For deployments requiring strict transactional guarantees across multiple collections, use a MongoDB replica set and implement session transactions.
- Run `npm run build` inside `client` to create the production frontend bundle.
- Do not use the default admin password in production.
"# chaitu" 
