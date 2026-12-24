# CampusGuide RAG API — MIT-ISB Admissions & Policy Assistant

A full-stack Retrieval-Augmented Generation (RAG) web application built during the **PSEB AI Engineering Bootcamp**. Users can ask natural-language questions about Margalla Institute of Technology (MIT-ISB) admissions, merit scholarships, tuition fees, exam rules, library hours, and hostel policies—or upload their own `.txt`, `.md`, or `.pdf` documents—and receive grounded answers with source citations and cosine-similarity scores.

- **Live Frontend:** https://campusguide-rag-api-frontend.vercel.app
- **Live API Docs:** https://campusguide-rag-api-production.up.railway.app/docs
- **LinkedIn Post:** https://www.linkedin.com/feed/update/urn:li:activity:7541967046042054656/

## Tech Stack

- **Backend:** Python, FastAPI, Pydantic, Uvicorn
- **AI & Retrieval:** Google Gemini API (`gemini-embedding-001` + `gemini-flash-latest`), NumPy normalized cosine-similarity search, `pypdf` for PDF extraction
- **Frontend:** Vanilla HTML, CSS, and JavaScript (`fetch` API)
- **Testing:** `pytest` (10 automated offline API tests with mocked embeddings/LLM) + Postman Collection v2.1
- **Deployment:** Railway (FastAPI backend) & Vercel / Netlify (static frontend)

## Project Structure

```
rag-api-activity/
├── backend/
│   ├── main.py                         # FastAPI app, CORS, and REST endpoints
│   ├── rag.py                          # Chunking, Gemini embeddings, cosine search, answer generation
│   ├── schemas.py                      # Pydantic request/response models
│   ├── data/                           # Startup knowledge base (.md files)
│   │   ├── admissions-faq.md
│   │   ├── scholarships-and-fees.md
│   │   └── campus-and-hostel-policies.md
│   ├── tests/
│   │   └── test_api.py                 # 10 automated tests (no API key required)
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   └── .env.example
├── frontend/
│   └── index.html                      # Single-page UI with quick prompts & file upload
├── Mini-RAG-API.postman_collection.json
├── README.md
└── .gitignore
```

## Run Locally

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env            # Windows: copy .env.example .env
# Edit .env and add your GEMINI_API_KEY
uvicorn main:app --reload
```

Then open:
- **Swagger UI:** http://127.0.0.1:8000/docs
- **Frontend:** open `frontend/index.html` in your browser

### Run Automated Tests

```bash
cd backend
pytest -v
```

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Welcome message and docs pointer |
| `GET` | `/health` | Service status, loaded document/chunk counts, and API key check |
| `GET` | `/documents` | List all indexed documents and their chunk counts |
| `POST` | `/documents` | Index a new text document (`{title, text}`) |
| `POST` | `/upload` | Upload and index a `.txt`, `.md`, or `.pdf` file (max 2 MB) |
| `DELETE` | `/documents/{title}` | Remove a document from the in-memory store |
| `POST` | `/ask` | Ask a question (`{question, top_k}`) and get an answer with sources |

## Deployment

- **Backend (Railway):** Root Directory = `backend`, Start Command = `uvicorn main:app --host 0.0.0.0 --port $PORT`, Environment Variable = `GEMINI_API_KEY`.
- **Frontend (Vercel / Netlify):** Root Directory = `frontend`, Framework Preset = `Other`, with `API_URL` in `frontend/index.html` set to the deployed Railway URL.

## Limitations

- Vector chunks are stored in memory (`RAGStore`), so documents added at runtime reset on server restart while `backend/data/*.md` reload automatically.
- No authentication layer is included in this demo; anyone with the URL can query or add documents.
