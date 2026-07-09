# Quantum AI Assistant

Monorepo for **Quantum AI** — ready to integrate with Quantum Chat later.

```
QuantumChat-AI-Assistant/
├── backend/     # API server (Express + TypeScript + Groq) — port 5001
├── frontend/    # Chat UI (React + Vite) — port 5175
└── package.json # Run both with npm run dev
```

## Quick start

### 1. Configure backend

```powershell
cd backend
copy .env.example .env
# Edit .env — set GROQ_API_KEY, MONGODB_URI, JWT_SECRET (16+ chars)
```

### 2. Install dependencies

From the **project root**:

```powershell
cd D:\QuantumLogics\QuantumChat\QuantumChat-AI-Assistant
npm install
npm run install:all
```

### 3. Run everything

**Both backend + frontend (one command):**

```powershell
npm run dev
```

Open **http://localhost:5175**

---

## Run separately (two terminals)

**Terminal 1 — Backend (API on port 5001):**

```powershell
cd backend
npm run dev
```

**Terminal 2 — Frontend (UI on port 5175):**

```powershell
cd frontend
npm run dev
```

Then open **http://localhost:5175**

---

## Root scripts

| Command | Description |
|---------|-------------|
| `npm run install:all` | Install backend + frontend dependencies |
| `npm run dev` | Start backend and frontend together |
| `npm run dev:backend` | API only |
| `npm run dev:frontend` | UI only |
| `npm run build` | Build both projects |
| `npm start` | Run production backend |

## Documentation

- Backend API: [backend/docs/API.md](./backend/docs/API.md)
- Backend details: [backend/README.md](./backend/README.md)
- Frontend details: [frontend/README.md](./frontend/README.md)

## Ports

| Service | Port | URL |
|---------|------|-----|
| Backend API | 5001 | http://localhost:5001/api/v1 |
| Frontend UI | 5175 | http://localhost:5175 |

## Integration with Quantum Chat

1. Run this project alongside Quantum Chat (backend `5000`, chat UI `5173`).
2. Set `AUTH_REQUIRED=true` in `backend/.env` and share `JWT_SECRET` with Quantum Chat.
3. Point Quantum Chat to `http://localhost:5001/api/v1` for AI features.
