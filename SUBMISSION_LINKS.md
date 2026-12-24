# Hands-on: Build, Test and Deploy Your Own RAG API — Submission

**Student:** Wilayat Ali (Trainee ID: `TRN-2026-000125`, Cohort: `PSEB-AI-ISB-01`)
**Project:** CampusGuide — MIT-ISB Admissions, Scholarships & Campus Policy RAG API

## Deliverable Links

1. **GitHub Repository:** https://github.com/Wilayat-1472/campusguide-rag-api
2. **Live Backend API Docs (Railway):** https://campusguide-rag-api-production.up.railway.app/docs
   - Health Endpoint: https://campusguide-rag-api-production.up.railway.app/health
3. **Live Frontend (Vercel):** https://campusguide-rag-api-frontend.vercel.app
4. **LinkedIn Post:** https://www.linkedin.com/feed/update/urn:li:activity:7541967046042054656/
5. **Postman Bonus (+10):**
   - Exported Collection v2.1: `Mini-RAG-API.postman_collection.json` (also in GitHub repo)
   - Live Railway Collection Run Screenshot: `screenshots/postman_collection_run_railway.png` (`6/6` requests passed, `13/13` assertions passed, `0` failed)

## Verification Summary

- **Automated Unit Tests (`pytest -v`):** `10/10` passed offline with mocked embeddings/generation.
- **Live Backend (`/health`):** `{"status":"ok","documents":3,"chunks":11,"api_key_set":true}`
- **Live Frontend + CORS:** Verified `Backend connected · 3 document(s), 11 chunks loaded` and live grounded Gemini answers with ranked cosine-similarity sources (`screenshots/live_frontend_demo.png`).
- **Security Check:** `.env` and `venv/` are excluded via `.gitignore` and not committed or packaged.
