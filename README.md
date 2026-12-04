# HARVESTIQ AI
**Harvest intelligence and market analytics.**

HARVESTIQ AI is a global agricultural market intelligence & supply-chain operating system supporting 195 countries, 28 UI languages, 25 currencies, 4 agricultural measurement units (`kg`, `MT`, `lb`, `bu`), interactive Leaflet satellite mapping, net-proceeds market matching, transport logistics estimation, supply-chain tracking, and a bilingual/multilingual AI Market Assistant.

## Quick Start (Kiro IDE Ready)

### 1. Frontend (React + Vite + TypeScript + Tailwind)
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser. The complete standalone interactive application is also mounted at `/harvestiq-app.html`.

### 2. Backend (Python + FastAPI + Gemini API)
```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp ../.env.example ../.env
uvicorn main:app --reload --port 8000
```

### 3. Run Unit Tests
```bash
cd backend
pytest
```

## Project Structure
- `.kiro/` — Specification-driven development docs (`requirements.md`, `design.md`, `tasks.md`), steering docs, and agent hooks.
- `frontend/` — React + Vite + TypeScript + Tailwind CSS app, components, data layer, and static assets (`harvestiq-logo.jpg`, `farmland-hero.jpg`).
- `backend/` — FastAPI REST API, Gemini AI chat endpoint, PostgreSQL/Supabase schema (`database/schema.sql`), and pytest calculation tests.

## Data Transparency Policy
- Rice (Aman-Fine, Boro-Medium) and Wheat/Ata benchmarks reference public listings from the Bangladesh Department of Agricultural Marketing (DAM).
- International prices, FX rates, forecasts, transport costs, and supply-chain workflows are clearly labeled as demonstration data or modeled estimates and are never guaranteed profits.
- Zero API keys or private credentials are included in this archive.
