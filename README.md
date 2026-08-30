# EduFinder Full-Stack Application

India's #1 Education Discovery Platform — built with React + Supabase + Gemini AI.

## Project Structure

```
EduFinder Education/
├── frontend/          # React + TypeScript + Vite + TailwindCSS
├── backend/           # Express.js + TypeScript (AI proxy)
└── supabase/          # SQL migration + seed files
```

## Quick Start

### 1. Set up Supabase
1. Create a project at [supabase.com](https://supabase.com)
2. Run `supabase/schema.sql` in the SQL Editor
3. Run `supabase/seed.sql` in the SQL Editor

### 2. Frontend
```bash
cd frontend
cp .env.example .env.local
# Fill in VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
npm install
npm run dev
```

### 3. Backend (AI Guide)
```bash
cd backend
cp .env.example .env
# Fill in GEMINI_API_KEY
npm install
npm run dev
```

Both servers must be running simultaneously. Frontend runs on `:5173`, backend on `:3001`.

## Features
- 🔍 **Search & Explore** — Filter 50,000+ institutions by type, fees, rating, courses
- 📊 **Compare** — Side-by-side comparison of up to 5 institutions  
- 🗺️ **Map View** — Geographic view of institutions across India
- 🤖 **AI Guide** — Real Gemini AI-powered college counselor chat
- 📋 **Dashboard** — Track saved, compared, and applied institutions
- 🔐 **Auth** — Email/password signup via Supabase Auth
- ⚙️ **Admin** — Full CRUD for institutions (admin role required)

## Environment Variables

### Frontend (`frontend/.env.local`)
| Variable | Description |
|---|---|
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Your Supabase anon/public key |
| `VITE_API_URL` | Backend URL (default: `http://localhost:3001`) |

### Backend (`backend/.env`)
| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key |
| `SUPABASE_URL` | Your Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key (server-side only) |
| `PORT` | Server port (default: `3001`) |