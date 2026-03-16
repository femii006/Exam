# MERN Task Manager (Full Stack)

This project is a **task management application** built with React (Vite) on the frontend and **Node/Express + MongoDB** on the backend.

## ✅ Features

- User registration and login (sessions with `express-session`)
- Protected routes for authenticated users
- Task CRUD (Create / Read / Update / Delete)
- Uses **bcrypt** for password hashing
- Stores sessions in MongoDB
- Clean UI with React Router

## 🧰 Tech Stack

- Frontend: React, Vite, React Router, Axios
- Backend: Node.js, Express, MongoDB, Mongoose
- Auth: Sessions (cookie-based) via `express-session` + `connect-mongo`

## 🚀 Getting Started

### 1) Backend: configure environment

1. Copy and update the environment file:
   ```bash
   cp server/.env.example server/.env
   ```
2. Update `server/.env` with a working MongoDB connection (e.g., `mongodb://localhost:27017/task-manager`).

### 2) Install dependencies

From the project root:

```bash
npm install
cd server
npm install
```

### 3) Run locally

#### Backend only

```bash
cd server
npm run dev
```

#### Frontend only

```bash
npm run dev
```

#### Full stack (frontend + backend)

From the project root:

```bash
npm run dev:full
```

Then open: **http://localhost:5173**

## 📌 Notes

- The frontend proxies `/api` requests to `http://localhost:4000`.
- Sessions are stored in MongoDB and managed via cookies (no JWT).
- Protected routes are enforced both on the frontend (React Router) and backend (middleware).

---

Happy hacking! 🚀
