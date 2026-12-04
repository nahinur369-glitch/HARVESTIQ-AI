# HARVESTIQ AI — System Design
- **Frontend**: React 18 + Vite + TypeScript + Tailwind CSS + Chart.js/Recharts + Leaflet (Esri World Imagery + Boundaries & Places).
- **Backend**: Python FastAPI REST API serving `/api/markets`, `/api/prices`, `/api/opportunities`, `/api/transport/estimate`, and `/api/ai/chat`.
- **Database**: PostgreSQL / Supabase relational schema (17 normalized tables in `backend/database/schema.sql`).
- **Security**: Server-side `GEMINI_API_KEY` only; Supabase Auth JWT validation for production routes; zero secrets committed.


