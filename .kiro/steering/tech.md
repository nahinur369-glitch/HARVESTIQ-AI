# Technical Steering — HARVESTIQ AI
- Keep frontend and backend cleanly separated; never expose secret keys in `frontend/`.
- Use exact unit/currency conversion formulas from a single centralized base unit (`BDT/kg` or `USD/MT`) so tables, charts, maps, and exports never drift.
- Maintain unit tests in `backend/tests/` for all financial and logistics formulas.
